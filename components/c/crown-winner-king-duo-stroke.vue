<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uov59hb0c.css';
import '../../css/g/gnwm0cbwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uov59hb0c"/><path class="gnwm0cbwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crown-winner-king-duo-stroke" /></template>
