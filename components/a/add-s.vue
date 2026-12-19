<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9c-k_bcv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9c-k_bcv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:add-s" /></template>
