<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2nos4bzk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2nos4bzk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:translate-3" /></template>
