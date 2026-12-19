<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vpkt5mkfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vpkt5mkfj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:settings-5" /></template>
