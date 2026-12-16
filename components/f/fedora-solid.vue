<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ecjstsbqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ecjstsbqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:fedora-solid" /></template>
