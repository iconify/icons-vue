<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iuzh0ngot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iuzh0ngot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-smile-beam-filled" /></template>
