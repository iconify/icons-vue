<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8olv8d0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8olv8d0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:virus-3" /></template>
