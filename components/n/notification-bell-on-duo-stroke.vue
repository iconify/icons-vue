<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ka1azfbog.css';
import '../../css/n/nvse__bpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ka1azfbog"/><path clip-rule="evenodd" class="nvse__bpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-on-duo-stroke" /></template>
