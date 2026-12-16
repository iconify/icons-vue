<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jku_dtb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jku_dtb-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-relay" /></template>
