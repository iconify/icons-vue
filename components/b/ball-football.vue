<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xrkq3q9nk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xrkq3q9nk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ball-football" /></template>
