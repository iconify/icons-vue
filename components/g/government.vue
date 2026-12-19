<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mo-8d_kvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mo-8d_kvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:government" /></template>
