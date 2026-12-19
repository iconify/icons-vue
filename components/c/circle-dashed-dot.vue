<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbr-te2oc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbr-te2oc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-dot" /></template>
