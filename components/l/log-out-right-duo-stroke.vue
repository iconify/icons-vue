<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atkrmdy9c.css';
import '../../css/e/er1moabif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atkrmdy9c"/><path class="er1moabif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-out-right-duo-stroke" /></template>
