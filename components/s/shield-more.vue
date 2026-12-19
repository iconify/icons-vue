<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6uys1ria.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6uys1ria"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-more" /></template>
