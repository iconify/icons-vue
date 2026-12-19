<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkgzo_xjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkgzo_xjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-triple-slash" /></template>
