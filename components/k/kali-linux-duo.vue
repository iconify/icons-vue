<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/th8gklbso.css';
import '../../css/s/sx9ud3z6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary th8gklbso"/><path class="primary sx9ud3z6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:kali-linux-duo" /></template>
