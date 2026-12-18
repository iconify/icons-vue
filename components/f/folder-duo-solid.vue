<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qn5g44b7m.css';
import '../../css/u/uu9z8g9ru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qn5g44b7m"/><path class="uu9z8g9ru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:folder-duo-solid" /></template>
