<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_0vzzbgn.css';
import '../../css/b/bdi2zxn-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_0vzzbgn"/><path class="bdi2zxn-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:moon-duo-stroke" /></template>
