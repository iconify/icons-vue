<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vaub4ub1l.css';
import '../../css/z/z3bsme1rr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vaub4ub1l"/><path class="z3bsme1rr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:youtube-duo-solid" /></template>
