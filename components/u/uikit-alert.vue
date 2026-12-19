<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ny8rn-bks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ny8rn-bks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-alert" /></template>
