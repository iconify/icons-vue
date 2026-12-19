<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wc6s3abwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wc6s3abwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-bookmark" /></template>
