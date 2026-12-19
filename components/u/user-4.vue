<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xzaroxikq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzaroxikq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-4" /></template>
