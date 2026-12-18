<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a41jhdbdk.css';
import '../../css/o/onv1dk3vk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="a41jhdbdk"/><path class="onv1dk3vk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medicine-pill-capsule-solid" /></template>
