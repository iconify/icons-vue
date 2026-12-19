<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kqsjxu33x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqsjxu33x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-text" /></template>
