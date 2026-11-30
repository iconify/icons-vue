<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_v7y5b8c.css';
import '../../css/i/iq4s5slzo.css';
import '../../css/m/m6f2fgddk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_v7y5b8c"/><path class="iq4s5slzo"/><path class="m6f2fgddk"/><path class="t_v7y5b8c"/><path class="iq4s5slzo"/><path class="m6f2fgddk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:layout-freeform-duotone" /></template>
