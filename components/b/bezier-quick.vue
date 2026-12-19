<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kvjo8ebwp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kvjo8ebwp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-quick" /></template>
