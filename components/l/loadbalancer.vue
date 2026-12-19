<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4t_62b4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4t_62b4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loadbalancer" /></template>
