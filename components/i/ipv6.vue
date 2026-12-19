<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wjcy3ccdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wjcy3ccdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ipv6" /></template>
