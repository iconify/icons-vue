<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/alzbrsa8t.css';
import '../../css/i/iw-h9ix6j.css';
import '../../css/g/gck22xi3r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alzbrsa8t"/><path class="iw-h9ix6j"/><path class="gck22xi3r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:three-dots-menu-vertical" /></template>
