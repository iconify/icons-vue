<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo2efjnbt.css';
import '../../css/x/xesq0wd5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lo2efjnbt"/><path class="xesq0wd5f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:figma-duo-stroke" /></template>
