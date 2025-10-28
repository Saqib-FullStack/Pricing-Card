<script>
  import { Check } from 'lucide-svelte';

  const plans = [
    {
      name: 'Basic',
      price: 9,
      period: '/month',
      features: [
        '10 Projects',
        '5 GB Storage',
        'Basic Support',
        'Email Support',
        'API Access',
        'Analytics Dashboard'
      ],
      featured: false,
      cta: 'Get Started'
    },
    {
      name: 'Pro',
      price: 29,
      period: '/month',
      features: [
        'Unlimited Projects',
        '50 GB Storage',
        'Priority Support',
        'Email & Chat Support',
        'Advanced API',
        'Advanced Analytics'
      ],
      featured: true,
      cta: 'Go Pro',
      popular: 'Most Popular'
    },
    {
      name: 'Enterprise',
      price: 99,
      period: '/month',
      features: [
        'Unlimited Projects',
        '500 GB Storage',
        '24/7 Support',
        'Dedicated Manager',
        'Custom API',
        'Custom Analytics'
      ],
      featured: false,
      cta: 'Contact Sales'
    }
  ];
</script>

<div class="min-h-screen bg-gradient-to-b from-gray-50 to-gray-100 py-20 px-6">
  <div class="max-w-7xl mx-auto text-center">
    <h1 class="text-5xl font-extrabold text-gray-900 tracking-tight">
      Flexible <span class="text-blue-600">Pricing</span> for Everyone
    </h1>
    <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
      Start small and scale up — our plans grow with your success.
    </p>
  </div>

  <div class="mt-16 grid gap-10 sm:grid-cols-2 lg:grid-cols-3 max-w-7xl mx-auto">
    {#each plans as plan}
      <div
        class={`relative flex flex-col p-8 rounded-3xl transition-all duration-300 border shadow-sm hover:shadow-2xl hover:-translate-y-1
          ${plan.featured 
            ? 'bg-gradient-to-b from-blue-600 to-blue-700 text-white border-blue-700 scale-105' 
            : 'bg-white border-gray-200 text-gray-800'}
        `}
      >
        {#if plan.popular}
          <span class="absolute -top-4 left-1/2 -translate-x-1/2 bg-gradient-to-r from-blue-500 to-indigo-500 text-white text-xs font-semibold px-3 py-1 rounded-full shadow-md">
            {plan.popular}
          </span>
        {/if}

        <div class="text-center mb-6">
          <h3 class="text-2xl font-bold">{plan.name}</h3>
          <div class="mt-3 flex justify-center items-end space-x-1">
            <span class="text-5xl font-extrabold">${plan.price}</span>
            <span class="text-lg opacity-80">{plan.period}</span>
          </div>
        </div>

        <ul class="space-y-4 mb-8 text-left">
          {#each plan.features as feature}
            <li class="flex items-center space-x-3">
              <div class={`p-1.5 rounded-full ${plan.featured ? 'bg-white/20' : 'bg-blue-100'}`}>
                <Check class={`h-4 w-4 ${plan.featured ? 'text-white' : 'text-blue-600'}`} />
              </div>
              <span class="text-base leading-relaxed">{feature}</span>
            </li>
          {/each}
        </ul>

        <button
          class={`w-full mt-auto py-3 px-6 text-base font-semibold rounded-xl shadow-md transition-all
            ${plan.featured 
              ? 'bg-white text-blue-700 hover:bg-gray-100' 
              : 'bg-blue-600 text-white hover:bg-blue-700'}
          `}
        >
          {plan.cta}
        </button>
      </div>
    {/each}
  </div>

  <div class="mt-16 text-center text-gray-500 text-sm">
    Need a custom plan? <a href="#" class="text-blue-600 font-semibold hover:underline">Contact us</a>
  </div>
</div>
