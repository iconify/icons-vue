<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qdjqwmb-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdjqwmb-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-2-simple" /></template>
