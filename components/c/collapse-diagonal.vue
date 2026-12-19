<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbm-8r39p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbm-8r39p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-diagonal" /></template>
