<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ha5x8jbfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ha5x8jbfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circle-heart-filled" /></template>
