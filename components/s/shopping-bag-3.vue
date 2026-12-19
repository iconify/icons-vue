<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c92uh3dai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c92uh3dai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-bag-3" /></template>
