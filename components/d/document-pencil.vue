<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8rohxc5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8rohxc5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:document-pencil" /></template>
