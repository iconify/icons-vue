<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tz3u-bbbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tz3u-bbbu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:address-book" /></template>
