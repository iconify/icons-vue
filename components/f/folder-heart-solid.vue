<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yj0p8yb3c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yj0p8yb3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-heart-solid" /></template>
