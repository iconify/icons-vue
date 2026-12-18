<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwtbesbvl.css';
import '../../css/w/wolz1jbpp.css';
import '../../css/z/z5xsu19jp.css';
import '../../css/o/o08lehbgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qwtbesbvl"/><path class="wolz1jbpp"/><path class="z5xsu19jp"/><path class="o08lehbgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:package-01-solid" /></template>
