<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p21h2ngwg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p21h2ngwg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:data-pool" /></template>
