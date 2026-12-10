<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zx7etjbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zx7etjbbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:dreame-logo" /></template>
