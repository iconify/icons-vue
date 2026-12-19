<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnicicb2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bnicicb2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-5" /></template>
