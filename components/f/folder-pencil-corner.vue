<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/blzr8yz0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="blzr8yz0k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-pencil-corner" /></template>
