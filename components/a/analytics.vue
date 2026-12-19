<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sl72p_rke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sl72p_rke"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:analytics" /></template>
