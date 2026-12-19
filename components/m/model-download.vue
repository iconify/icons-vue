<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4vn7jbft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4vn7jbft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:model-download" /></template>
