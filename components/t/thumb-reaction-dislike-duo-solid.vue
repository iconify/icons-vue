<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lcib_dojf.css';
import '../../css/d/d11k3yqae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lcib_dojf"/><path class="d11k3yqae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-dislike-duo-solid" /></template>
