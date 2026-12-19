<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwm0z4hzt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwm0z4hzt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-user" /></template>
