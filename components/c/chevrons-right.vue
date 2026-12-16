<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iywf2_pdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iywf2_pdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chevrons-right" /></template>
