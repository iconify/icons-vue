<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/p/pes8zd2wy.css';
import '../../css/g/gws1ttb1k.css';
import '../../css/i/icj2mem8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pes8zd2wy"/><path class="gws1ttb1k"/><path class="icj2mem8n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:eighth-notes-duotone" /></template>
