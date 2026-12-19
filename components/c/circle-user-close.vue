<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tni2b9ceg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tni2b9ceg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-user-close" /></template>
