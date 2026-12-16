<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lt25_hcbp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lt25_hcbp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:headlight-low-solid" /></template>
