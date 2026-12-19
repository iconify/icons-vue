<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wdt_wvb9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wdt_wvb9i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-e" /></template>
