<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xqag0-b1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xqag0-b1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:person-swim" /></template>
