<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/b_vq_roon.css';
import '../../css/k/k0tjsnb3i.css';
import '../../css/p/ppk7hob6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b_vq_roon"/><path class="k0tjsnb3i"/><path class="ppk7hob6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:balcony-duotone" /></template>
