<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lge6-_3ha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lge6-_3ha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:better-auth-logo" /></template>
