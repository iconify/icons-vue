<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fbas2enip.css';
import '../../css/l/l9nbagnsi.css';
import '../../css/t/tvo4jqbvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fbas2enip"/><path class="l9nbagnsi"/><path class="tvo4jqbvm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-clock" /></template>
