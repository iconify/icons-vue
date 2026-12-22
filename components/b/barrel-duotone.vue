<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/iatdaz3kn.css';
import '../../css/n/nsdazjw0v.css';
import '../../css/y/y0ktji8za.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="iatdaz3kn"/><path class="nsdazjw0v"/><path class="y0ktji8za"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:barrel-duotone" /></template>
