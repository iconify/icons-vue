<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nq4cmzban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nq4cmzban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-8" /></template>
