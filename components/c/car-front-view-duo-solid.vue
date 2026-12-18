<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/heswl2b3t.css';
import '../../css/k/ktu3cgbos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="heswl2b3t"/><path clip-rule="evenodd" class="ktu3cgbos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:car-front-view-duo-solid" /></template>
