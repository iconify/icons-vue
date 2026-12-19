<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z8n8-9baz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z8n8-9baz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:function-pencil" /></template>
