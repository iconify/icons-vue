<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cc77yz7cx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cc77yz7cx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:convert-service" /></template>
