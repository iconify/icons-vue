<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/i/ix_4okhwy.css';
import '../../css/k/kh7cc_8yw.css';
import '../../css/v/vajax-0mf.css';
import '../../css/m/mbmr6rovb.css';
import '../../css/i/idiyalb8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ix_4okhwy"/><path class="kh7cc_8yw"/><path class="vajax-0mf"/><path class="mbmr6rovb"/><path class="idiyalb8h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chart-stacked-duotone" /></template>
