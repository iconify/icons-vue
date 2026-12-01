<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ihz0ip65l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ihz0ip65l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:zsh-filled" /></template>
