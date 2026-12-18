<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vc4zl91lj.css';
import '../../css/l/ljeug_blc.css';
import '../../css/a/aq_140b3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vc4zl91lj"/><path class="ljeug_blc"/><path class="aq_140b3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wheelchair" /></template>
