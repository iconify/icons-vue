<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bjc63sbbc.css';
import '../../css/f/fw1grebac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bjc63sbbc"/><path class="fw1grebac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-solid" /></template>
