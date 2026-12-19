<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-0nszbog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-0nszbog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:moon-broken" /></template>
