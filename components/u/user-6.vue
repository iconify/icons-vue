<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-ssgmv-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-ssgmv-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-6" /></template>
