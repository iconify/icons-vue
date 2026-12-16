<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/s/sm1edb8ji.css';
import '../../css/i/ip134d8an.css';
import '../../css/o/ohtj0i3jo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="sm1edb8ji wm-k"/><path class="ip134d8an"/><path class="ohtj0i3jo wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:megaphone-off" /></template>
