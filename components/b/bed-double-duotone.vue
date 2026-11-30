<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uhv214b7n.css';
import '../../css/g/g-j9dsueb.css';
import '../../css/p/p6ms0lbdw.css';
import '../../css/l/lh_8lcb-x.css';
import '../../css/b/bod4n0b3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uhv214b7n"/><path class="g-j9dsueb"/><path class="p6ms0lbdw"/><path class="lh_8lcb-x"/><path class="bod4n0b3z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bed-double-duotone" /></template>
