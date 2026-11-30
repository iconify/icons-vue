<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/m/mrr5dnb9x.css';
import '../../css/y/ykz5-7k0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="ot8yzyb7e"/><path class="mrr5dnb9x"/><path class="ykz5-7k0x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:book-a-duotone" /></template>
