<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kd9k7xbuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kd9k7xbuy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-keep-up-right" /></template>
