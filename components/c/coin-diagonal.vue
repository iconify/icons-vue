<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zih2av5pb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zih2av5pb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:coin-diagonal" /></template>
