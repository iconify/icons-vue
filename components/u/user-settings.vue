<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kf3e4cqjg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kf3e4cqjg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-settings" /></template>
