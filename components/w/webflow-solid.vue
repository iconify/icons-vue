<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcaxzwb1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcaxzwb1n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:webflow-solid" /></template>
