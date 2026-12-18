<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rb5wa7blz.css';
import '../../css/b/bjc63sbbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rb5wa7blz"/><path class="bjc63sbbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-duo-solid" /></template>
