<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ufhlr_62i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ufhlr_62i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:advert-off" /></template>
