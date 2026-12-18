<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h1aiybqcb.css';
import '../../css/w/w1-2ld-im.css';
import '../../css/b/bjc63sbbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h1aiybqcb"/><path class="w1-2ld-im"/><path class="bjc63sbbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-love-heart-solid" /></template>
