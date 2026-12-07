<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvdh3ybpu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lvdh3ybpu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:npm" /></template>
