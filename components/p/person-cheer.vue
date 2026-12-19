<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nf72io36v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nf72io36v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:person-cheer" /></template>
