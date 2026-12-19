<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxbsrc3if.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxbsrc3if"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-user" /></template>
