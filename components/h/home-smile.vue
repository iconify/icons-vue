<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eogf80bdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eogf80bdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-smile" /></template>
