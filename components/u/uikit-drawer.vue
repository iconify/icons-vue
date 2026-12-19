<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jm6-9ebxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jm6-9ebxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-drawer" /></template>
