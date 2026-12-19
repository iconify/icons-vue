<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/q/qhbftzb8h.css';
import '../../css/l/l9mznrgdu.css';
import '../../css/k/k4u8ilbpe.css';
import '../../css/d/d27sdu8vl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="qhbftzb8h"/><path class="l9mznrgdu"/></g><path class="k4u8ilbpe"/><path class="d27sdu8vl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:flag-duotone" /></template>
