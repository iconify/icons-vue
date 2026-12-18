<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vuym1hbct.css';
import '../../css/v/vsjxmd40z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vuym1hbct"/><path class="vsjxmd40z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lightning-thunder-electric-on-duo-stroke" /></template>
