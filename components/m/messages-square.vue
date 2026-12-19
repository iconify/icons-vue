<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sf7qaw7qy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sf7qaw7qy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:messages-square" /></template>
