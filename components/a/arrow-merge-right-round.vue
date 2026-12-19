<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kase9-b5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kase9-b5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-merge-right-round" /></template>
