<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1zfh9b5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1zfh9b5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-6" /></template>
