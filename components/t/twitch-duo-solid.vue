<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kek6g6b-t.css';
import '../../css/q/qr9t9ibcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kek6g6b-t"/><path class="qr9t9ibcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitch-duo-solid" /></template>
