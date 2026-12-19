<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b1w73icbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b1w73icbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-6" /></template>
