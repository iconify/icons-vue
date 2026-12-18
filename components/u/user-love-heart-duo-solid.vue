<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fbfm75bxm.css';
import '../../css/c/c4_o6b0hs.css';
import '../../css/q/q2xzxz7-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fbfm75bxm"/><path class="c4_o6b0hs"/><path class="q2xzxz7-j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-love-heart-duo-solid" /></template>
