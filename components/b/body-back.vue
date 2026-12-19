<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_tf5cbwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_tf5cbwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:body-back" /></template>
