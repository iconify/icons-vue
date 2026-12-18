<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lxu_jd-zq.css';
import '../../css/t/t-hipq4rl.css';
import '../../css/r/rb2szbcsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lxu_jd-zq"/><path class="t-hipq4rl"/><path class="rb2szbcsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:android-duo-solid" /></template>
