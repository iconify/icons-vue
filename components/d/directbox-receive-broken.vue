<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1_-zqhqi.css';
import '../../css/f/fv00kp75v.css';
import '../../css/b/bflvo6byv.css';
import '../../css/i/io406wv-b.css';
import '../../css/j/ja_-izb1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1_-zqhqi"/><path class="fv00kp75v"/><path class="bflvo6byv"/><path class="io406wv-b"/><path class="ja_-izb1z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:directbox-receive-broken" /></template>
