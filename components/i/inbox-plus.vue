<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mnsg5cb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mnsg5cb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-plus" /></template>
