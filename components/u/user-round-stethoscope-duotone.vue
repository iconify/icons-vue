<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/v/vntwm7caw.css';
import '../../css/i/iddxmebap.css';
import '../../css/t/ty-zitbel.css';
import '../../css/i/ig-kolbmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vntwm7caw"/><path class="iddxmebap"/><path class="ty-zitbel"/><path class="ig-kolbmk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:user-round-stethoscope-duotone" /></template>
