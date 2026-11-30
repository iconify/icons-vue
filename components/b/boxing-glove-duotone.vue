<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/h/hdc19w1qe.css';
import '../../css/s/si48fvbvt.css';
import '../../css/p/p8-to-b6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hdc19w1qe"/><path class="si48fvbvt"/><path class="p8-to-b6p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:boxing-glove-duotone" /></template>
