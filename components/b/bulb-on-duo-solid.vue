<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v4v20lblo.css';
import '../../css/b/b0b9fjnfl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v4v20lblo"/><path class="b0b9fjnfl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bulb-on-duo-solid" /></template>
