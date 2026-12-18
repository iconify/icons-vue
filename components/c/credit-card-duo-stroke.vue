<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi4u99bhm.css';
import '../../css/h/hb42fu14n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bi4u99bhm"/><path class="hb42fu14n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:credit-card-duo-stroke" /></template>
