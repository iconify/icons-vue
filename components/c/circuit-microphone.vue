<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oyl983bvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oyl983bvf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-microphone" /></template>
