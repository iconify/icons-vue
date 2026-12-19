<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ptdyg-bxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ptdyg-bxm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:reset" /></template>
