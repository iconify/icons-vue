<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ci958qv5r.css';
import '../../css/q/qvonrzbmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ci958qv5r"/><path class="qvonrzbmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:question-mark-circle-duo-solid" /></template>
