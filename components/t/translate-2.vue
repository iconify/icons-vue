<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xqxam_10t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xqxam_10t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:translate-2" /></template>
