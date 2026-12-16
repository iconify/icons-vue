<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvohfffwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvohfffwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-breaker" /></template>
