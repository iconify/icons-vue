<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oa2rg0boz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oa2rg0boz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:aperture-2" /></template>
